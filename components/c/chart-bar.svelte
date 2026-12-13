<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b6-uhvcyz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b6-uhvcyz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:chart-bar" {...props}></Icon>
