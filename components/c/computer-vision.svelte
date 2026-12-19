<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrpf_dbzw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nrpf_dbzw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:computer-vision" {...props}></Icon>
