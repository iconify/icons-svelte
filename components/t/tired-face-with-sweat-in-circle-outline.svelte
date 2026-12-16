<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ajg-bobgb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ajg-bobgb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:tired-face-with-sweat-in-circle-outline" {...props}></Icon>
