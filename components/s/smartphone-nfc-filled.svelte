<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vxs96hbcc.css';
import '../../css/s/sl5xifo8v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vxs96hbcc"/><path class="sl5xifo8v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:smartphone-nfc-filled" {...props}></Icon>
