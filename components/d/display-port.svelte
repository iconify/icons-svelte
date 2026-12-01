<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vnxujlbjb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vnxujlbjb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:display-port" {...props}></Icon>
