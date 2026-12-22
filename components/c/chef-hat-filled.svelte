<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pruqp-bsc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pruqp-bsc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:chef-hat-filled" {...props}></Icon>
