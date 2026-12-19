<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xlutlz-9y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xlutlz-9y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth" {...props}></Icon>
