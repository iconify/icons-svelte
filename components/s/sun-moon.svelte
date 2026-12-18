<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrj6p8qat.css';
import '../../css/f/fk36wnbfp.css';
import '../../css/d/dab8x6myj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="fk36wnbfp"/><path class="dab8x6myj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:sun-moon" {...props}></Icon>
