<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dqwp4obzr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dqwp4obzr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-exclamation-mark" {...props}></Icon>
