<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xa4qafbpv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xa4qafbpv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-top-bottom-left" {...props}></Icon>
