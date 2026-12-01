<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iuw2abcsp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iuw2abcsp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:folder-root-filled" {...props}></Icon>
