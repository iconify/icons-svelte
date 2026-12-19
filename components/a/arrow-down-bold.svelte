<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/op4wgbbgw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="op4wgbbgw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-down-bold" {...props}></Icon>
