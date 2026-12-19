<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xwbu7abpu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xwbu7abpu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:shopping-bag-clock-solid" {...props}></Icon>
