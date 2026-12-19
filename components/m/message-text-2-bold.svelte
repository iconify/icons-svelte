<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m_y5mv3rx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m_y5mv3rx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:message-text-2-bold" {...props}></Icon>
