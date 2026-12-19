<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aci_b03ha.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aci_b03ha"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:radio-fm" {...props}></Icon>
