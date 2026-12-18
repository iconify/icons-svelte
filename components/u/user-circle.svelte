<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/f/fh9_5dbvm.css';
import '../../css/v/vfyh4x4wc.css';
import '../../css/h/hn2fqz15n.css';
import '../../css/u/uxur33nut.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="fh9_5dbvm"/><path class="vfyh4x4wc"/><path class="hn2fqz15n"/><path class="uxur33nut"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:user-circle" {...props}></Icon>
