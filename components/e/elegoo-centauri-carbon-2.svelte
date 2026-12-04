<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ujp9rkloq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ujp9rkloq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:elegoo-centauri-carbon-2" {...props}></Icon>
