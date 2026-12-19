<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e5w93cb6a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e5w93cb6a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:clipboard-check" {...props}></Icon>
