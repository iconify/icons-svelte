<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xlrkn9bwq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xlrkn9bwq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:list" {...props}></Icon>
