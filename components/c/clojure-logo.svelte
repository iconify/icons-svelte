<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zf6rgybvr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zf6rgybvr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:clojure-logo" {...props}></Icon>
