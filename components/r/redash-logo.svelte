<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t08xybcim.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t08xybcim"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:redash-logo" {...props}></Icon>
