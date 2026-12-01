<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tksvju_ic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tksvju_ic"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:wand-filled" {...props}></Icon>
