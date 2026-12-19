<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cc81qgbyx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cc81qgbyx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-horiz-tidy-up" {...props}></Icon>
