<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/apx11acmk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="apx11acmk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:rating-12-plus-filled" {...props}></Icon>
