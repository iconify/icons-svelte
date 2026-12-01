<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ic48ykrlc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ic48ykrlc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:rating-16-plus-filled" {...props}></Icon>
