<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kw1-d7bpg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kw1-d7bpg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:meteor-logo" {...props}></Icon>
