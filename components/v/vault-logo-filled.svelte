<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tlbpqs4xy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tlbpqs4xy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:vault-logo-filled" {...props}></Icon>
