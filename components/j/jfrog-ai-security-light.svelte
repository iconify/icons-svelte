<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tgpjg-bkq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="tgpjg-bkq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-ai-security-light" {...props}></Icon>
