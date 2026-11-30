<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fey8bpb3x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fey8bpb3x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:clojure-logo-filled" {...props}></Icon>
