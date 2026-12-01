<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrj6p8qat.css';
import '../../css/a/a7joytavx.css';
import '../../css/h/heybjfbms.css';
import '../../css/z/za2wbbz4v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="a7joytavx"/><circle class="heybjfbms"/><circle class="za2wbbz4v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:persons-holding-hands" {...props}></Icon>
