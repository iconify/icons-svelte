<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pr2o696kr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pr2o696kr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ubuntu-logo-filled" {...props}></Icon>
