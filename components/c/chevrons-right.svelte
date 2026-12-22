<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gvvl_acsn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gvvl_acsn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="struq:chevrons-right" {...props}></Icon>
