<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o-v8qmbht.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o-v8qmbht"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:square-rotated-forbid-2-filled" {...props}></Icon>
