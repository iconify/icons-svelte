<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i4xydol5b.css';
import '../../css/o/osg468bav.css';
import '../../css/d/d1u8afe7m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="i4xydol5b"/><path class="osg468bav"/><circle class="d1u8afe7m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:la-1x1" {...props}></Icon>
