<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/umqjo8bue.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="umqjo8bue"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-pin" {...props}></Icon>
