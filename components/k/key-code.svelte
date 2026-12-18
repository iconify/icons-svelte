<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eujhpgbta.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eujhpgbta"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:key-code" {...props}></Icon>
