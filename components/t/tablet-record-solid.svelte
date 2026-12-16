<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q_ezhk_uh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q_ezhk_uh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:tablet-record-solid" {...props}></Icon>
