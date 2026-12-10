<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hbxbhvu4u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":32,"height":32};
const content = `<path class="hbxbhvu4u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:a11y-project" {...props}></Icon>
