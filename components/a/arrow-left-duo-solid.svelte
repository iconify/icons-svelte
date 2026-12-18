<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l-mvzirfp.css';
import '../../css/a/ag8m3b2ki.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l-mvzirfp"/><path class="ag8m3b2ki"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-left-duo-solid" {...props}></Icon>
