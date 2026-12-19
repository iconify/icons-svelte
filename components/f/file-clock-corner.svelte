<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pzs4emb0l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pzs4emb0l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-clock-corner" {...props}></Icon>
