<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mvf6f5bqb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mvf6f5bqb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:star-solid" {...props}></Icon>
