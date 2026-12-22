<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hch53ib7w.css';
import '../../css/s/simhxwbdd.css';
import '../../css/l/l_fae7rzf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="hch53ib7w"/><path class="simhxwbdd"/><path class="l_fae7rzf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:file-clock-filled" {...props}></Icon>
