<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g9_7wbcoy.css';
import '../../css/p/p1ickubyp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g9_7wbcoy"/><path class="p1ickubyp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:search-big-duo-stroke" {...props}></Icon>
