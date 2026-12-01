<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ezyq0ckgv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ezyq0ckgv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:cell-signal-1-filled" {...props}></Icon>
