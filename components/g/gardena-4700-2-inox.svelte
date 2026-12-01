<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qza3e9mby.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qza3e9mby"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:gardena-4700-2-inox" {...props}></Icon>
