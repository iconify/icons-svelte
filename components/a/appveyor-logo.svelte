<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r162xvbej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r162xvbej"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:appveyor-logo" {...props}></Icon>
