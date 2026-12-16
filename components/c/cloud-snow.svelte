<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mh8r46bcw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mh8r46bcw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:cloud-snow" {...props}></Icon>
