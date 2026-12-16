<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pa3gkmb4u.css';
import '../../css/y/yjrzc9bfg.css';
import '../../css/m/mb253i2nx.css';
import '../../css/z/zap3x27dr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pa3gkmb4u wm-k"/><path class="wm-k yjrzc9bfg"/><path class="mb253i2nx wm-k"/><path class="wm-k zap3x27dr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:shrimp" {...props}></Icon>
