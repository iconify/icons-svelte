<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j90jx6b6a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j90jx6b6a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sort-arrow-up-z-a" {...props}></Icon>
