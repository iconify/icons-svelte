<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/phutflb7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="phutflb7u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:drum-bold" {...props}></Icon>
