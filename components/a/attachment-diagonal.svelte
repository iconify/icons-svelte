<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ue3h98bcy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ue3h98bcy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:attachment-diagonal" {...props}></Icon>
