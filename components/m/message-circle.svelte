<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jd5ankb-r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jd5ankb-r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle" {...props}></Icon>
