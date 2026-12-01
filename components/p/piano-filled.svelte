<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zeexte7ds.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zeexte7ds"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:piano-filled" {...props}></Icon>
