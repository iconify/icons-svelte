<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/or6ydib5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="or6ydib5r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:codecov-logo" {...props}></Icon>
