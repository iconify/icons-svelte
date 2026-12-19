<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tx3m6g3dn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tx3m6g3dn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:generative-model" {...props}></Icon>
