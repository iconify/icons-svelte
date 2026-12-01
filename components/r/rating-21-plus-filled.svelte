<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ilm_5ibuz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ilm_5ibuz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:rating-21-plus-filled" {...props}></Icon>
