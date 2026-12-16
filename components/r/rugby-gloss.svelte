<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o77a4bb8u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o77a4bb8u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:rugby-gloss" {...props}></Icon>
