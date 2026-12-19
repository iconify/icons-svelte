<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vaeb8sotf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vaeb8sotf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:film" {...props}></Icon>
