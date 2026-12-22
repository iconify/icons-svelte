<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/clxpvrbgo.css';
import '../../css/k/knj93qovz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="clxpvrbgo"/><path class="knj93qovz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:tablet-smartphone-filled" {...props}></Icon>
