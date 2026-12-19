<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dneq-xb_g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dneq-xb_g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-in-up-left-s" {...props}></Icon>
