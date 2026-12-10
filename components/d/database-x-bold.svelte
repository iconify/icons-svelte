<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hzdbd2bnb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="hzdbd2bnb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:database-x-bold" {...props}></Icon>
