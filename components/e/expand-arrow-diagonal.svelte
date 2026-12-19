<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xczd5n4jw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xczd5n4jw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:expand-arrow-diagonal" {...props}></Icon>
