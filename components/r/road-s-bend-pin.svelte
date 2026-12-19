<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o95cbcc4e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o95cbcc4e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:road-s-bend-pin" {...props}></Icon>
