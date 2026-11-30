<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pnm6pzr6x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pnm6pzr6x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:statamic-logo" {...props}></Icon>
