<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wrv4bxbso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wrv4bxbso"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:walkie-talkie-gloss" {...props}></Icon>
