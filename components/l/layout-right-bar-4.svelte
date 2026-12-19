<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d__7r-_cz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d__7r-_cz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-right-bar-4" {...props}></Icon>
