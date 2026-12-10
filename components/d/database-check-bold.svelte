<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f18c841fk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="f18c841fk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:database-check-bold" {...props}></Icon>
