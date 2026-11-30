<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vj9khdbxa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vj9khdbxa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:conventional-commits-logo" {...props}></Icon>
