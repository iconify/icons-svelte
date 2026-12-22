<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pqeizzbud.css';
import '../../css/d/d6sau6wfc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pqeizzbud"/><path class="d6sau6wfc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:shield-house-filled" {...props}></Icon>
