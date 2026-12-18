<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c9-hb8b8y.css';
import '../../css/h/hnqe1ipvq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="c9-hb8b8y"/><path clip-rule="evenodd" class="hnqe1ipvq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:train-duo-solid" {...props}></Icon>
