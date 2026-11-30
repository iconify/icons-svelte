<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ok78fbbux.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ok78fbbux"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:unpkg-logo" {...props}></Icon>
