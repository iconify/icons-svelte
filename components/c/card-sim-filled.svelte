<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nup1b29er.css';
import '../../css/i/i2ikovb1i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nup1b29er"/><path clip-rule="evenodd" class="i2ikovb1i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:card-sim-filled" {...props}></Icon>
