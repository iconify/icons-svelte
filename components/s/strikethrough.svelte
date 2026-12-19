<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ko5wh5k4q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ko5wh5k4q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:strikethrough" {...props}></Icon>
