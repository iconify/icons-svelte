<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mfctgwb4z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mfctgwb4z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:bell" {...props}></Icon>
