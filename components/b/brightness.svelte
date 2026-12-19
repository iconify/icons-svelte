<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/thgb8jyza.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="thgb8jyza"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brightness" {...props}></Icon>
