<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sr2j5hbss.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sr2j5hbss"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:code-playhead-solid" {...props}></Icon>
