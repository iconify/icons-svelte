<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c95qabccq.css';
import '../../css/w/w9dbbcbwt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c95qabccq"/><path class="w9dbbcbwt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:search-duo-solid" {...props}></Icon>
