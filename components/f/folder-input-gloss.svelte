<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qqd8qq7th.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qqd8qq7th"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-input-gloss" {...props}></Icon>
