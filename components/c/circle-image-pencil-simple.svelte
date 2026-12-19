<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c0rhroi6o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c0rhroi6o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-image-pencil-simple" {...props}></Icon>
