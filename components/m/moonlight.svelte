<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jvia_980o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jvia_980o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:moonlight" {...props}></Icon>
