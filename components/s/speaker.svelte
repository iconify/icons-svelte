<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e39is8bnc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path transform="translate(6)" class="e39is8bnc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:speaker" {...props}></Icon>
