<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nqv0ocbrp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nqv0ocbrp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:check" {...props}></Icon>
