<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v-d91acmz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="v-d91acmz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:square-text-align-middle-right-filled" {...props}></Icon>
