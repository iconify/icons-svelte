<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yta9ht71z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yta9ht71z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:square-rotated-asterisk-filled" {...props}></Icon>
