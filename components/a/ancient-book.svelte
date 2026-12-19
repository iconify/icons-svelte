<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e1mfogb8k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e1mfogb8k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ancient-book" {...props}></Icon>
