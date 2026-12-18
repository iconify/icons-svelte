<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vva5c0b_b.css';
import '../../css/v/v4n8fq-me.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vva5c0b_b"/><path class="v4n8fq-me"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:file-02-contrast" {...props}></Icon>
