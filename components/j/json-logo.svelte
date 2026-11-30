<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ac-r0fb8a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ac-r0fb8a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:json-logo" {...props}></Icon>
