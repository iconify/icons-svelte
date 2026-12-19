<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c5w1b7yyt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c5w1b7yyt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-default-column-width" {...props}></Icon>
