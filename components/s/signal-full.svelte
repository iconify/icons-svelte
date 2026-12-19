<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ni4xll7nl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ni4xll7nl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:signal-full" {...props}></Icon>
