<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rxbjc26il.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rxbjc26il"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:brackets-heart" {...props}></Icon>
