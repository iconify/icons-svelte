<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xm01b_bvy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xm01b_bvy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-settings-corner" {...props}></Icon>
