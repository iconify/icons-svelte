<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qp6yw_2zs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qp6yw_2zs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-up-broken" {...props}></Icon>
