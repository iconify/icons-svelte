<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pwya_fh6t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pwya_fh6t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-bottom-left" {...props}></Icon>
