<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/io2pwb7jq.css';
import '../../css/j/j1d1-mbgk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="io2pwb7jq"/><path class="j1d1-mbgk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:search-duo-stroke" {...props}></Icon>
