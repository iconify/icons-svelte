<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nzome4blm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nzome4blm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:message-forward-filled" {...props}></Icon>
