<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xodpr6oox.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xodpr6oox"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:play" {...props}></Icon>
