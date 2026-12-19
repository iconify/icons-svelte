<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zkg8-ntqt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zkg8-ntqt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-up-right-down-left" {...props}></Icon>
