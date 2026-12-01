<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jlq-2sskg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jlq-2sskg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:notes-filled" {...props}></Icon>
