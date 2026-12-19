<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h18s8_r0m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h18s8_r0m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:table-synonyms" {...props}></Icon>
