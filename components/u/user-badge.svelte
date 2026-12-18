<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipq1z-bjh.css';
import '../../css/d/dccobwjld.css';
import '../../css/d/dnfrg0vkt.css';
import '../../css/o/o4z42acic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="dccobwjld"/><path class="dnfrg0vkt"/><path class="o4z42acic"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:user-badge" {...props}></Icon>
