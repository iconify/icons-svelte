<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cbx7racib.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cbx7racib"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="cbi:elegoo-centauri-2" {...props}></Icon>
