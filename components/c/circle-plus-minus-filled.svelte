<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/diisw6bed.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="diisw6bed"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circle-plus-minus-filled" {...props}></Icon>
