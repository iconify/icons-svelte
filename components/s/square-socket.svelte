<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u61je_abn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u61je_abn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-socket" {...props}></Icon>
