<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gwyv3oqmb.css';
import '../../css/r/rmv-h4bpg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gwyv3oqmb"/><path clip-rule="evenodd" class="rmv-h4bpg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:smart-contract-duo-solid" {...props}></Icon>
