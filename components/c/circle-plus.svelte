<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h4ojri3oh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h4ojri3oh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-plus" {...props}></Icon>
